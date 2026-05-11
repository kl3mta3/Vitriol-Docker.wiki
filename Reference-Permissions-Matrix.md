# Permissions matrix

Authoritative reference for what each built-in role can do, and how custom-role overlays compose.

## Built-in roles at a glance

| Role | Singleton? | Daily cap | Stone | Self-compile | Manage users | Server settings |
|---|---|---|---|---|---|---|
| **super_admin** | Yes (DB-enforced) | None | Always | Always | Everyone, incl. admins | Yes |
| **admin** | No | Yes (default 500) | Default on | Default on | User/Viewer/Pending; suspend other admins; no ban-admin | Read-only |
| **user** | No | Yes (default 50) | Per-user grant | Per-user grant | No | No |
| **viewer** | No | N/A — no conversions | No | No | No | No |
| **pending** | No | N/A — locked screen | No | No | No | No |

## Full capability matrix

Each row is one capability constant from `web/auth/permissions.py`. ✓ means the role has it by default; — means it doesn't; ✓★ means the capability exists but is *only* effective when paired with the per-user grant column being set.

| Capability | Super admin | Admin | User | Viewer | Pending |
|---|---|---|---|---|---|
| `view_app` | ✓ | ✓ | ✓ | ✓ | — (Pending screen only) |
| `run_conversion` | ✓ | ✓ | ✓ | — | — |
| `use_stone` | ✓ | ✓ (configurable) | ✓★ (per-user grant) | — | — |
| `use_self_compile` | ✓ (configurable) | ✓ (configurable) | ✓★ (per-user grant) | — | — |
| `view_profile` | ✓ | ✓ | ✓ | ✓ | — |
| `view_users_tab` | ✓ | ✓ | — | — | — |
| `view_server_tab` | ✓ | — | — | — | — |
| `create_user` | ✓ | ✓ | — | — | — |
| `create_admin` | ✓ | — | — | — | — |
| `delete_admin` | ✓ | — | — | — | — |
| `reset_other_creds` | ✓ | ✓ (for user/viewer/pending) | — | — | — |
| `reset_any_creds` | ✓ (incl. other admins) | — | — | — | — |
| `suspend_user` | ✓ | ✓ | — | — | — |
| `ban_user` | ✓ | ✓ | — | — | — |
| `suspend_admin` | ✓ | ✓ (only the super_admin in some flows; check the code) | — | — | — |
| `ban_admin` | ✓ | — | — | — | — |
| `approve_pending` | ✓ | ✓ | — | — | — |
| `grant_stone` | ✓ | ✓ | — | — | — |
| `grant_self_compile` | ✓ (subject to Self-compile defaults section) | ✓ (likewise) | — | — | — |
| `restart_server` | ✓ | ✓ | — | — | — |
| `edit_server_settings` | ✓ | — | — | — | — |
| `view_own_files` | ✓ | ✓ | ✓ | ✓ (if granted) | — |
| `view_others_files` | ✓ | ✓ | — | — | — |
| `download_others_files` | ✓ | ✓ | — | — | — |
| `delete_others_files` | ✓ | ✓ | — | — | — |

Notes:

- **Stone + self-compile for User**: requires the per-user grant on the user's row OR a custom role that grants the capability. The capability constant is `use_stone` / `use_self_compile`; per-user grants are flags on the user row that OR with role capabilities.
- **Pending users** see only the "Awaiting approval" screen. They can sign out. No other functionality.
- **Viewer + view_own_files**: granted by default in current versions; viewers see *their* file history but no conversions land there because they can't run conversions. This row is for upgrade-path use cases.

## Super admin invariants

The `super_admin` role has hard-coded protections that no other rule can override:

- Exactly one row with `role = super_admin` (DB-enforced via partial unique index `WHERE role = 'super_admin'`)
- **Cannot be deleted** — every delete path checks and refuses
- **Cannot be demoted** — every role-update path checks and refuses
- **Cannot be banned** — every ban path checks and refuses
- **Cannot be suspended** — every suspend path checks and refuses
- **Password sign-in always enabled** for the super admin — even when the master toggle is off, the super admin can sign in with username + password (recovery escape hatch)

These invariants are enforced server-side, not just hidden in the UI. Attempting any of them via the API returns 400 with an explanatory message.

## Custom role composition rules

A custom role with `base_role = X`:
- **Adds** capabilities to the base role's defaults
- **Cannot grant** capabilities the base role doesn't allow

The custom role's capability set is `base_role's default caps ∪ explicit caps you checked, intersected with base_role's ceiling`.

Examples:

| Base | Explicit caps | Effective caps |
|---|---|---|
| user | use_stone | user defaults + Stone |
| user | delete_admin | user defaults (delete_admin filtered — user can't grant it) |
| viewer | view_files_tab, download_others_files | viewer defaults + the two extras |
| admin | edit_server_settings | admin defaults (edit_server_settings filtered — only super_admin can) |

## Per-user grants

Two flags on the User row override role defaults:

- `stone_enabled` — adds `use_stone` to the user's effective caps, regardless of role
- `self_compile_enabled` — adds `use_self_compile`

Set these from the admin Users tab (granular per-user) without creating a custom role.

## Capability check order

When Vitriol asks "can this user do X":

1. Is the user banned or unverified? → 403 always
2. Is the user pending and X is anything other than viewing the pending screen? → 403
3. Compute effective capabilities:
   - Start with the user's role's defaults
   - If custom_role_id is set, replace with custom role's effective caps
   - OR in per-user grants (`stone_enabled`, `self_compile_enabled`)
4. Is X in the effective set? → allow, else 403

This is the order `has_capability(user, capability)` checks. UI gates use the same function as API gates, so what you can see in the UI matches what you can do via the API.

## Tier hierarchy for cross-user actions

Some actions require the actor's role to be ≥ the target's role. The ranking:

1. super_admin
2. admin
3. user
4. viewer
5. pending

Examples:
- An admin can suspend a user, viewer, or pending (lower tiers), but not another admin
- A super admin can suspend an admin
- No one can suspend the super admin

The "edit own row" cases bypass this — every user can edit their own profile via `/profile`.

## Next

→ **[Format support](Reference-Format-Support.md)**
