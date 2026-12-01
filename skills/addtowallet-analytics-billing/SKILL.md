---
name: addtowallet-analytics-billing
description: Report on AddToWallet pass performance (saves, scans, trends), credit usage, plan limits and billing history. Read-only. Use for dashboards, summaries and "how are we doing / what's my usage" questions.
---

# Analytics, usage and billing (read-only)

Tools: `atw_get_overall_card_stats`, `atw_get_card_stats`, `atw_get_dynamic_card_stats`, `atw_get_group_stats`, `atw_get_report_data(start_date, end_date)`, `atw_get_total_saves`, `atw_get_credits`, `atw_get_credits_usage`, `atw_get_credit_usage_details`, `atw_get_plan_details`, `atw_get_active_subscription`, `atw_get_billing_save_limit`, `atw_get_billing_history`, `atw_get_receipt_url`, `atw_get_autopay_status`, `atw_get_addon_autopay_status`, `atw_create_billing_portal_session`.

## Workflow
- **Performance**: `atw_get_report_data` with an explicit ISO date range for trends; `atw_get_overall_card_stats` for the headline; `atw_get_card_stats(card_id)` to compare individual passes. Present a short table plus 2-3 observations (best pass, drop-offs, week-over-week change). State the date range used.
- **Usage vs limit**: `atw_get_billing_save_limit` + `atw_get_plan_details`. Warn when usage is above ~80% of the limit.
- **Credits**: `atw_get_credits`, then `atw_get_credits_usage` / `atw_get_credit_usage_details` to explain where they went.
- **Invoices**: `atw_get_billing_history`, then `atw_get_receipt_url(payment_intent)` for a specific receipt.

## Billing changes
This plugin cannot subscribe, cancel, buy credits or change auto-pay. For any change, call `atw_create_billing_portal_session` and give the user the link to complete it themselves.
