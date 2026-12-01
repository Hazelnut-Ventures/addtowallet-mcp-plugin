---
name: addtowallet-notifications
description: Send, schedule, update and review push notifications to AddToWallet cardholders (lock-screen wallet messages). Use for announcements, offers and reminders to a group or filtered audience.
---

# Notifications to cardholders

Tools: `atw_send_notification`, `atw_notify_group_users`, `atw_notify_bulk_filtered`, `atw_schedule_notification`, `atw_get_scheduled_notifications`, `atw_update_scheduled_notification`, `atw_delete_scheduled_notification`, `atw_get_notification_history`, `atw_get_group_stats`.

## Workflow
1. **Audience**: identify the group or filter. Use `atw_get_group_stats` to get the recipient count.
2. **Draft** the message with the user: wallet notifications are short, one line works best, and must not contain secrets. Never send marketing to people who have not opted in.
3. **Preview and confirm**: show the final text, the audience and the recipient count, and wait for an explicit yes. Sending cannot be recalled.
4. **Send**: `atw_notify_group_users(group_id, message)` for a whole group, `atw_notify_bulk_filtered(filters)` for a filtered subset, or `atw_send_notification(payload)` for the general case. To send later use `atw_schedule_notification(payload)` (state the time and time zone back to the user).
5. **Review**: `atw_get_notification_history()` for delivery stats; `atw_get_scheduled_notifications()` to see what is queued; `atw_update_scheduled_notification` / `atw_delete_scheduled_notification` to change or cancel before it goes out.

Look at `atw_get_notification_history` output once to learn the exact `payload` shape before composing one.
