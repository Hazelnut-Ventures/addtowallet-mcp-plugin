---
name: addtowallet-getting-started
description: Use first for any AddToWallet task (Apple Wallet / Google Wallet passes, loyalty, tickets, coupons, memberships). Explains authentication, workspace scoping, the safety rules for destructive actions, and which skill to use next.
---

# AddToWallet: getting started

AddToWallet creates and manages Apple Wallet and Google Wallet passes. The `addtowallet` MCP server exposes the account's passes, customers, notifications and settings as `atw_*` tools.

## Authentication
- Credentials are configured on the MCP connection (an API key sent as `Authorization: Bearer <key>`), never in chat. **Never ask the user to paste an API key or password into the conversation.** If a tool returns an authentication error, tell the user to add their API key in the plugin's settings (Claude Code) or set the `ATW_API_KEY` environment variable (Cursor, Codex, Gemini CLI), create one in the AddToWallet dashboard if needed, and restart the client.
- To confirm the connection works, call `atw_get_current_user`, then `atw_get_plan_details` to learn plan limits.
- If the user has several workspaces (client accounts), call `atw_get_workspaces` and ask which one to use. Workspace scope is configured on the connection, not in chat.

## Safety rules
1. Read before you write: fetch the object (`atw_get_card`, `atw_get_group`, ...) and show the user what will change.
2. Ask for explicit confirmation before any destructive or bulk action: `atw_delete_*`, `atw_bulk_delete_customers`, `atw_remove_*`, and any send (`atw_send_notification`, `atw_notify_*`, `atw_schedule_notification`, `atw_resend_not_started_passes`). State exactly how many people or passes are affected.
3. Deletes are irreversible. Never delete to "retry"; edit instead.
4. Never invent pass fields. Fetch an existing pass of the same type (`atw_get_card`) or the template (`atw_get_dynamic_template`) and mirror its field names.
5. Respect plan limits (`atw_get_share_limit_status`, `atw_get_billing_save_limit`). Billing changes are done by the user in the billing portal (`atw_create_billing_portal_session` returns the link).

## Which skill next
| Goal | Skill |
| --- | --- |
| Create / edit / share one pass | `addtowallet-create-pass` |
| Many personalised passes, CSV import | `addtowallet-bulk-dynamic-passes` |
| Customer lists and groups | `addtowallet-customer-groups` |
| Stamps, points, scans, check-ins | `addtowallet-loyalty-checkin` |
| Push messages to cardholders | `addtowallet-notifications` |
| Stats, reports, usage, billing info | `addtowallet-analytics-billing` |
| Team members and client workspaces | `addtowallet-team-workspaces` |
| Sign-up forms and webhooks | `addtowallet-forms-webhooks` |
