# Creating & assigning custom roles

Custom roles are overlays on top of a built-in role's ceiling. Use them for cases the five built-ins don't cover — "Beta tester (user with Stone)", "QA contractor (admin without delete-admin)", "Documentation writer (user with download-others-files)", etc.

## The model

Every user has exactly one **base role** (one of the five built-ins). A custom role is an extra dial that:

- Can grant *additional* capabilities on top of the base role's defaults
- Can NOT grant capabilities the base role doesn't allow (the base is a ceiling)
- Does NOT change the base — the user's `role` column stays the same so role-based queries ("all admins") keep working

Example: a custom role named **Beta Tester** with `base_role = user`:
- A user assigned this role still has `user` as their `role` column
- The custom role enables `use_stone`
- Effective capabilities = base user's defaults + Stone

If you tried to enable `delete_admin` on this custom role, the toggle would be ignored — `user` base role can never delete admins.

## Opening the role manager

`/admin/users` → **Manage roles** button (top-right of the page).

<!-- SCREENSHOT: /admin/users page with the Manage roles button highlighted. -->

A dialog opens listing existing custom roles with their base role + capability counts.

<!-- SCREENSHOT: The Manage roles dialog showing existing custom roles in a table or list, plus a "New role" button. -->

## Creating a new role

Click **New role** in the dialog.

The role-edit form appears with:

<!-- SCREENSHOT: The New role dialog showing Name, Base role dropdown, and the capability checkbox grid. -->

| Field | What it does |
|---|---|
| **Name** | Free text, shown to admins in the role picker and to users in the nav bar as their role label. Examples: `Beta Tester`, `Support Agent`, `Read-only viewer (extended)` |
| **Base role** | The capability ceiling. Custom role can only grant capabilities the base role would allow. |

Below those, the capability grid:

<!-- SCREENSHOT: The capability grid section of the role-edit form showing checkboxes for view_app, run_conversion, use_stone, use_self_compile, view_profile, view_users_tab, view_server_tab, etc. -->

Each row is one capability constant (full list in [Permissions matrix](Reference-Permissions-Matrix.md)). Check the ones you want this role to grant **in addition to** what the base role provides.

Capabilities the base role already grants are pre-checked and disabled — you can't un-grant them. Capabilities the base role can't ever grant (e.g. `delete_admin` for a `user`-based role) are also disabled.

Click **Save**.

## Example custom roles

### Beta Tester

```
Name:       Beta Tester
Base role:  user
Extra caps: use_stone (yes), use_self_compile (no)
```

A regular user with Stone capability. Can use the byte-preserving cross-format mode but can't self-compile to .py/.exe.

### Support Agent

```
Name:       Support Agent
Base role:  admin
Extra caps: (nothing extra — they get all default admin caps)
Remove:     suspend_user (un-checkable — admin gets this by default)
```

Actually — you can't *remove* base-role caps via the custom role. Custom roles are additive only. If you want to restrict an admin (e.g. "support agents can't suspend"), you need to either:

- Create a `user`-based custom role with admin-like additions (view_users_tab + reset_other_creds, but not suspend_user)
- Or live with the limitation (the model doesn't support negative capabilities)

### Read-only Viewer (extended)

```
Name:       Read-only Viewer (extended)
Base role:  viewer
Extra caps: view_files_tab, download_others_files
```

A viewer who can also see and download other people's converted files. Read-only but with cross-user visibility.

## Assigning a custom role

In `/admin/users`, click **Manage** on a user.

In the edit dialog, the **Custom role** dropdown lists all defined custom roles plus a "None" option.

<!-- SCREENSHOT: User edit dialog showing the Custom role dropdown opened with available custom roles listed. -->

Pick one → Save. The user's effective capabilities now reflect the custom role overlay. They keep their original base role in the `role` column.

The user's display label in the nav bar updates to the custom role's name:

<!-- SCREENSHOT: Top nav showing the user's username plus the custom role label (e.g. "Beta Tester") in the role tag. -->

## Custom roles as the sign-up default

In **Server settings → Sign-up → Default role on sign-up**, the dropdown includes:
- Built-in: Viewer, Pending, User
- Custom roles: every custom role you've defined, listed below the built-ins

<!-- SCREENSHOT: Server settings Sign-up section with the Default role dropdown opened, showing both built-in and custom role options. -->

Pick a custom role → new sign-ups arrive with that role assigned automatically. Useful for "everyone signs up as a Beta Tester until I flip them to regular user."

## Editing an existing custom role

**Manage roles → click the role**. Same form as Create, pre-populated. Changes apply **immediately** to every user wearing this role.

⚠ Changing a custom role's `base_role` is destructive — it can demote a bunch of users' effective ceiling at once. There's a confirmation prompt:

<!-- SCREENSHOT: Confirmation dialog when changing a custom role's base_role, warning "This will change capabilities for N users." -->

## Deleting a custom role

**Manage roles → click the role → Delete** at the bottom.

Confirmation: "Delete <role>? Users currently assigned to it will revert to their base role with no overlay."

Users assigned this role have their `custom_role_id` set to NULL — they keep their base role and lose the custom overlay's extra capabilities.

## Per-user grants vs custom roles

Vitriol has two ways to grant Stone or self-compile to a specific user:

1. **Custom role with that capability** — affects everyone in the role
2. **Per-user grant** — toggles on the user's edit dialog, affects only that user

When both are set, **either one** is sufficient — they OR together. Use:

- Custom roles for "everyone in this group gets X"
- Per-user grants for "this one specific person gets X as an exception"

## Capability list

See [Permissions matrix](Reference-Permissions-Matrix.md) for the full reference of what each capability gates.

## Common questions

**Why can't I remove a capability the base role grants?**
The base role is a floor as well as a ceiling — it defines the *minimum* the custom role can provide. To get a "less than user" role, base on `viewer` and selectively add capabilities.

**Can I make a custom super_admin role?**
No. `super_admin` is a singleton built-in; you can't base custom roles on it.

**Can a user have multiple custom roles?**
No, one at a time. Pick the role with the union of capabilities you need.

**What if I rename a built-in role?**
You can't — built-in roles have fixed identifiers (`super_admin`, `admin`, `user`, `pending`, `viewer`). Custom roles let you change the display label without changing the underlying identity (`role` column stays `user` but the displayed label is whatever you named the custom role).

## Next

→ **[Approving pending users](Admin-Approving-Pending.md)**
