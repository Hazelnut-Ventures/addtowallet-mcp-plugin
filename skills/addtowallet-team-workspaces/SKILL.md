---
name: addtowallet-team-workspaces
description: Manage AddToWallet team members and client workspaces - invite or remove members, create workspaces for clients, allocate credits, and review workspace usage. Use for agency/multi-client and team-access tasks.
---

# Team and workspaces

Tools: `atw_get_team_members`, `atw_get_teams`, `atw_add_team_member(email, role)`, `atw_remove_team_member(email)`, `atw_get_workspaces`, `atw_get_workspace`, `atw_create_workspace`, `atw_update_workspace`, `atw_delete_workspace`, `atw_get_workspace_stats`, `atw_allocate_workspace_credits(workspace_id, amount)`, `atw_add_workspace_member`, `atw_remove_workspace_member`.

## Workflow
- **Review access first**: `atw_get_team_members` / `atw_get_workspaces`. Show the current state before changing it.
- **Invite**: `atw_add_team_member(email, role)` or `atw_add_workspace_member(workspace_id, email, role)`. This emails the person; confirm the address and role (least privilege by default).
- **Remove**: confirm the email and what access they lose, then `atw_remove_team_member` / `atw_remove_workspace_member`.
- **Client workspaces**: `atw_create_workspace(name)`; check `atw_get_workspace_stats` before allocating credits with `atw_allocate_workspace_credits` (confirm the amount, it comes from the parent account).
- **Delete workspace**: irreversible and removes its passes. Require the user to type the workspace name back before calling `atw_delete_workspace`.

Workspace-scoped work: the connection's `ATW_WORKSPACE_ID` setting determines which workspace other tools act on.
